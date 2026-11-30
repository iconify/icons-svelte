<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dn-ilo3ha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dn-ilo3ha"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dash-logo" {...props}></Icon>

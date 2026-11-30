<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wst3nhzid.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wst3nhzid"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:datacamp-logo" {...props}></Icon>

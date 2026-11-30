<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pvda64bwi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pvda64bwi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openbao-logo" {...props}></Icon>

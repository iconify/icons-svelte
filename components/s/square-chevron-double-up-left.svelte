<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ih6s9-ixz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ih6s9-ixz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-double-up-left" {...props}></Icon>

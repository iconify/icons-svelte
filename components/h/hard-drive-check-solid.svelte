<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y6-5yog4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y6-5yog4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:hard-drive-check-solid" {...props}></Icon>

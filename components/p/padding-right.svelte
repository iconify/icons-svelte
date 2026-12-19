<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eg6jen-fc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eg6jen-fc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:padding-right" {...props}></Icon>

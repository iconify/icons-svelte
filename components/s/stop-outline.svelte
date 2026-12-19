<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bwuii-b-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bwuii-b-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:stop-outline" {...props}></Icon>

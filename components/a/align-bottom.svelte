<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rx6oayrhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rx6oayrhk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-bottom" {...props}></Icon>

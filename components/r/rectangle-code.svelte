<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlhh6zy1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlhh6zy1e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-code" {...props}></Icon>

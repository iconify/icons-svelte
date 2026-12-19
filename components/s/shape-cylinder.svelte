<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b8cmjgbkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b8cmjgbkh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-cylinder" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/el4b5vbel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="el4b5vbel"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-short-ellipse" {...props}></Icon>

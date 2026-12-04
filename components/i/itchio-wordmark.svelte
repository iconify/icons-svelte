<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_3v8vbbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="f_3v8vbbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:itchio-wordmark" {...props}></Icon>

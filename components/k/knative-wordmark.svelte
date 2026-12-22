<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-sb31qjg.css';
import '../../css/b/b7_k61ybl.css';
import '../../css/r/rlb734c6s.css';
import '../../css/l/ltghwokjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="j-sb31qjg"/><path class="b7_k61ybl"/><path class="rlb734c6s"/><path class="ltghwokjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:knative-wordmark" {...props}></Icon>

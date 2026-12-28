<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/le2qpsbdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="le2qpsbdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:wagtail-wordmark" {...props}></Icon>

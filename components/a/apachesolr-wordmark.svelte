<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ouh3qdb4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ouh3qdb4k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:apachesolr-wordmark" {...props}></Icon>

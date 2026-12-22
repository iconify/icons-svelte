<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gh726lfig.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gh726lfig"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:longhorn-wordmark" {...props}></Icon>

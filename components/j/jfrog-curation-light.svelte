<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffnk3qgqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ffnk3qgqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-curation-light" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/msoo8pbsu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="msoo8pbsu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-artifactory-dark" {...props}></Icon>

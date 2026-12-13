<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c3eba2bbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="c3eba2bbl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-connect-dark" {...props}></Icon>

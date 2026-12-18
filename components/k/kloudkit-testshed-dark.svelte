<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2mw6abuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="x2mw6abuj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-testshed-dark" {...props}></Icon>

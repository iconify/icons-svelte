<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5flmibhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="u5flmibhr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:issued-dark" {...props}></Icon>

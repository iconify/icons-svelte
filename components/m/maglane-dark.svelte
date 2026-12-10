<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vabwm71no.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vabwm71no"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:maglane-dark" {...props}></Icon>

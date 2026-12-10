<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/df44y9glv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="df44y9glv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:arrows-clockwise-slash-bold" {...props}></Icon>

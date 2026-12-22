<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_d9u8b7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t_d9u8b7n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:nference-dark" {...props}></Icon>

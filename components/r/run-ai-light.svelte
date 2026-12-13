<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/odgsxfedr.css';
import '../../css/z/zfdvc3afk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="odgsxfedr"/><path class="zfdvc3afk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:run-ai-light" {...props}></Icon>

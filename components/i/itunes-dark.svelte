<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i825i9bdg.css';
import '../../css/z/zv1oaegyv.css';
import '../../css/b/bk8o6uekz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="i825i9bdg"/><path class="zv1oaegyv"/><path class="bk8o6uekz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:itunes-dark" {...props}></Icon>

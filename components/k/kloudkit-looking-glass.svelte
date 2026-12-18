<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f42yyob3l.css';
import '../../css/r/r-65bobnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f42yyob3l"/><path class="r-65bobnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-looking-glass" {...props}></Icon>

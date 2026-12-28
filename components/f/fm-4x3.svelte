<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/loxjsacwk.css';
import '../../css/c/ci3ecjbnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="loxjsacwk"/><path class="ci3ecjbnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:fm-4x3" {...props}></Icon>

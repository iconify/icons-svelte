<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9o5lqgpd.css';
import '../../css/u/u2_jvcbjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9o5lqgpd"/><path class="u2_jvcbjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-duo-stroke" {...props}></Icon>

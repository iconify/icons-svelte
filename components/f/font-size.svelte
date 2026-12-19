<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx15n0rls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx15n0rls"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:font-size" {...props}></Icon>

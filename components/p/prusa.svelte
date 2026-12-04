<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zni047hau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zni047hau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:prusa" {...props}></Icon>

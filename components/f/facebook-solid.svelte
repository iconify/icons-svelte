<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jxhg1sb0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jxhg1sb0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:facebook-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5s_qc4du.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5s_qc4du"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:bag" {...props}></Icon>

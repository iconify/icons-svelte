<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pe32i38tk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pe32i38tk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:trophy" {...props}></Icon>

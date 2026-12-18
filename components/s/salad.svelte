<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5_jk_bec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5_jk_bec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:salad" {...props}></Icon>

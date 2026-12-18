<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wj_dyvyed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wj_dyvyed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:reddit-new" {...props}></Icon>

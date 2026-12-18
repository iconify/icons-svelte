<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v24otgxhq.css';
import '../../css/n/nr3_d1tvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v24otgxhq"/><path class="nr3_d1tvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:discord-duo-stroke" {...props}></Icon>

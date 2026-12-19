<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/td8f-eiph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="td8f-eiph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-music" {...props}></Icon>

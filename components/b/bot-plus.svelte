<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b36039b0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b36039b0x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:bot-plus" {...props}></Icon>

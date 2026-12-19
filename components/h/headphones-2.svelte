<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezrl5gbfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezrl5gbfg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:headphones-2" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pmnux9b6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pmnux9b6p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:remove-auto-layout" {...props}></Icon>

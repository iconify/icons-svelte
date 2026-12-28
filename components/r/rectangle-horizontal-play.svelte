<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/axsdfnz4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="axsdfnz4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:rectangle-horizontal-play" {...props}></Icon>

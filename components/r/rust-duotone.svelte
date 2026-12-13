<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l9f6pta4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l9f6pta4p primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:rust-duotone" {...props}></Icon>

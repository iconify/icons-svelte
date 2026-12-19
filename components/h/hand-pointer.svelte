<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfn7ebc4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfn7ebc4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hand-pointer" {...props}></Icon>

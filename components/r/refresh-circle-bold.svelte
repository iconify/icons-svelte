<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aoej4vsqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aoej4vsqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-circle-bold" {...props}></Icon>

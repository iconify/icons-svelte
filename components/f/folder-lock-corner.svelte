<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h94-trbmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h94-trbmr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-lock-corner" {...props}></Icon>

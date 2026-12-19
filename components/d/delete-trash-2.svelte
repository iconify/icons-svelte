<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m472ki92w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m472ki92w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:delete-trash-2" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zifaklbrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zifaklbrc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-group-3" {...props}></Icon>

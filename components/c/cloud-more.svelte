<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_g96jb4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f_g96jb4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-more" {...props}></Icon>

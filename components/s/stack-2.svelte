<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lk769hbuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lk769hbuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stack-2" {...props}></Icon>

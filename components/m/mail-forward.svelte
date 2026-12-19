<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzrh21_lq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzrh21_lq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-forward" {...props}></Icon>

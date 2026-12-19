<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6_hh_bzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c6_hh_bzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:person-tai-chi" {...props}></Icon>

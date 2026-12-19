<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hh5f03bvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hh5f03bvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-user" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jiv_mgr4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jiv_mgr4i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-question" {...props}></Icon>

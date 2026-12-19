<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hss94lbpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hss94lbpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-group-2" {...props}></Icon>

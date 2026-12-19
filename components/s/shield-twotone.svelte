<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdecsy_tt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdecsy_tt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-twotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ohv_7d_ww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ohv_7d_ww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:avatar-woman" {...props}></Icon>

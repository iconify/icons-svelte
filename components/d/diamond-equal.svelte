<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q2yh_jbrs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q2yh_jbrs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-equal" {...props}></Icon>

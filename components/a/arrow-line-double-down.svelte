<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcpu58wnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcpu58wnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-line-double-down" {...props}></Icon>

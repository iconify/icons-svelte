<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mfut7ofmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mfut7ofmv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stroke-line-cap-square" {...props}></Icon>

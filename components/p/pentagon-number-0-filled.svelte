<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hkusswbzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hkusswbzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-0-filled" {...props}></Icon>

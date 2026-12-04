<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kr4zqkbse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kr4zqkbse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:biqu-panda-breath" {...props}></Icon>

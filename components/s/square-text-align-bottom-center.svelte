<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sgg19qbtu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sgg19qbtu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-bottom-center" {...props}></Icon>

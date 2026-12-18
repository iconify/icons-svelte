<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmox2wb1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmox2wb1g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-down" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdxq9wb0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdxq9wb0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="simple-icons:googleearthengine" {...props}></Icon>

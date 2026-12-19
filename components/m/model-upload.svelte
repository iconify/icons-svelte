<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iz-tn86nv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iz-tn86nv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:model-upload" {...props}></Icon>

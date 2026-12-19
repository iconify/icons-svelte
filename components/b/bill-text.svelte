<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qiuslpb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qiuslpb8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bill-text" {...props}></Icon>

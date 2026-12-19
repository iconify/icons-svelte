<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yatv-qbpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yatv-qbpb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-gif" {...props}></Icon>

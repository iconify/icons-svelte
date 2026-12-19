<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq_ddhtpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq_ddhtpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-word" {...props}></Icon>

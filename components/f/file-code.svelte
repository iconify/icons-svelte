<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dty-tgb8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dty-tgb8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:file-code" {...props}></Icon>

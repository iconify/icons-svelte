<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z8n8-9baz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z8n8-9baz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:function-pencil" {...props}></Icon>

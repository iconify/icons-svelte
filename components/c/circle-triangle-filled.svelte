<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abqeozb8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abqeozb8n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circle-triangle-filled" {...props}></Icon>

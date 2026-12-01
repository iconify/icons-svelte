<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tjv-apb8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tjv-apb8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-sd-card-filled" {...props}></Icon>

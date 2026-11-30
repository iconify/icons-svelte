<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m6wg_qa8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m6wg_qa8d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bentoml-logo-filled" {...props}></Icon>

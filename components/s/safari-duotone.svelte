<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h_p-a2ipk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h_p-a2ipk primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:safari-duotone" {...props}></Icon>

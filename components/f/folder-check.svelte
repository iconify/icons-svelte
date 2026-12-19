<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke-brv35i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ke-brv35i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-check" {...props}></Icon>

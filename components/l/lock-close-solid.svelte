<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/ddta6fbho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ddta6fbho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lock-close-solid" {...props}></Icon>

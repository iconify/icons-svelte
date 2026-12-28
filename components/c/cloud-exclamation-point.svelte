<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7qhxhbsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d7qhxhbsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:cloud-exclamation-point" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gd0d5lb6o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gd0d5lb6o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:justify-content-flex-end" {...props}></Icon>

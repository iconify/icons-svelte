<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qezp5bcsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qezp5bcsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-lock" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z51akjepe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z51akjepe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:document-simple" {...props}></Icon>

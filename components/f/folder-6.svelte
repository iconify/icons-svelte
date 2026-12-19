<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx5wqlp4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sx5wqlp4i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-6" {...props}></Icon>

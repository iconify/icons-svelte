<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vuy2-ebkv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vuy2-ebkv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-netbeans-ide-logo" {...props}></Icon>

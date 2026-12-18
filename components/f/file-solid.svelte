<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkkmmbc3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zkkmmbc3x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-solid" {...props}></Icon>

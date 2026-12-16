<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hw2k2bplc.css';
import '../../css/l/l5wjrq8uc.css';
import '../../css/h/htlo1syct.css';
import '../../css/p/p--ddabxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hw2k2bplc wm-k"/><path class="l5wjrq8uc wm-a"/><path class="htlo1syct wm-a"/><path class="p--ddabxi wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:mehndi-hand" {...props}></Icon>

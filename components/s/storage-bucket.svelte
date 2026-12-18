<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bedz4cblk.css';
import '../../css/w/w91pjcb-z.css';
import '../../css/g/gmpt2lbtv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bedz4cblk"/><path class="w91pjcb-z"/><path class="gmpt2lbtv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:storage-bucket" {...props}></Icon>

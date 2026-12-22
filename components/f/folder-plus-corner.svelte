<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/h/hy4bqtl8s.css';
import '../../css/g/g7liyfb6o.css';
import '../../css/k/k855fccup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="hy4bqtl8s"/><path class="g7liyfb6o"/><path class="k855fccup"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:folder-plus-corner" {...props}></Icon>

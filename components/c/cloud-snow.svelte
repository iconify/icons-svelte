<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/xfcnssbvw.css';
import '../../css/h/h3qjryb3l.css';
import '../../css/a/awhb9rt0b.css';
import '../../css/x/x_-wjcp9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="xfcnssbvw"/><path class="h3qjryb3l"/><path class="awhb9rt0b"/><path class="x_-wjcp9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:cloud-snow" {...props}></Icon>

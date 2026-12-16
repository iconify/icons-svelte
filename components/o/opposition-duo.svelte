<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/orxg1kb6h.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uitvwjb5m.css';
import '../../css/z/zdb8tm4pi.css';
import '../../css/p/ppjxvky7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="orxg1kb6h secondary"/><g class="dt0cm9dhy primary"><path class="uitvwjb5m"/><path class="zdb8tm4pi"/><path class="ppjxvky7w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:opposition-duo" {...props}></Icon>

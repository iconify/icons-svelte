<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tmnyjbzlw.css';
import '../../css/a/ae-e09b3w.css';
import '../../css/h/h6aa2bqxm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tmnyjbzlw"/><path class="ae-e09b3w"/><path class="h6aa2bqxm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:separator" {...props}></Icon>

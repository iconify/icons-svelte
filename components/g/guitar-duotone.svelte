<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pswc8kb4b.css';
import '../../css/n/nugq01b5i.css';
import '../../css/j/j2a4xcybs.css';
import '../../css/e/e2l4p1bil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pswc8kb4b"/><path class="nugq01b5i"/><path class="j2a4xcybs"/><path class="pswc8kb4b"/><path class="e2l4p1bil"/><path class="nugq01b5i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:guitar-duotone" {...props}></Icon>

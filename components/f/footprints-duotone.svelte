<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l5y3qehpz.css';
import '../../css/o/o-99zybwe.css';
import '../../css/h/har2w3mkv.css';
import '../../css/g/g6jjwho2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l5y3qehpz"/><path class="o-99zybwe"/><path class="l5y3qehpz"/><path class="o-99zybwe"/><path class="har2w3mkv"/><path class="g6jjwho2g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:footprints-duotone" {...props}></Icon>

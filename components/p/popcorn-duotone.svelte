<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bs5vd01ch.css';
import '../../css/g/gjs6zqb7z.css';
import '../../css/r/rzomu099o.css';
import '../../css/v/vlbhumbdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bs5vd01ch"/><path class="gjs6zqb7z"/><path class="rzomu099o"/><path class="vlbhumbdf"/><path class="bs5vd01ch"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:popcorn-duotone" {...props}></Icon>

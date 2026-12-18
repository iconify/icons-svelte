<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9hytb0m.css';
import '../../css/j/joidn9qeu.css';
import '../../css/b/b42h9vb7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9hytb0m"/><path class="joidn9qeu"/><path class="b42h9vb7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:target-check" {...props}></Icon>

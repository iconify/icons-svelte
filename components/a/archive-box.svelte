<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/e/es9yy7b6f.css';
import '../../css/j/jumr-bs9t.css';
import '../../css/y/y8biyd8nd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="es9yy7b6f"/><path class="jumr-bs9t"/><path class="y8biyd8nd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:archive-box" {...props}></Icon>

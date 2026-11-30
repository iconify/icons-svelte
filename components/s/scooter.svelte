<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/juf4x5l-c.css';
import '../../css/o/om9q-0iid.css';
import '../../css/q/qg30-0bpg.css';
import '../../css/t/tk3r1ikjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="juf4x5l-c"/><path class="om9q-0iid"/><path class="qg30-0bpg"/><path class="tk3r1ikjd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scooter" {...props}></Icon>

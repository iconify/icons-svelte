<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3up6l0wb.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/ae-va4dmi.css';
import '../../css/i/i-cz4acav.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3up6l0wb secondary"/><g class="dt0cm9dhy primary"><path class="ae-va4dmi"/><path class="i-cz4acav"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:line-start-triangle-duo" {...props}></Icon>

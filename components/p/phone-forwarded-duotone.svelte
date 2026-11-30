<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mja955j-z.css';
import '../../css/y/ymhuvfz3p.css';
import '../../css/n/nok4zacfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mja955j-z"/><path class="ymhuvfz3p"/><path class="nok4zacfl"/><path class="mja955j-z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:phone-forwarded-duotone" {...props}></Icon>

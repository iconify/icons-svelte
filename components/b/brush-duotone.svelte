<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/f/fublu0bvf.css';
import '../../css/v/v6y988unk.css';
import '../../css/n/nwet6ocrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="fublu0bvf"/><path class="v6y988unk"/><path class="nwet6ocrw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:brush-duotone" {...props}></Icon>

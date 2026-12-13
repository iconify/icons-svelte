<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ngee8acte.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/flmw145rc.css';
import '../../css/f/fjq0pl70c.css';
import '../../css/e/egwplhi-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ngee8acte secondary"/><g class="dt0cm9dhy primary"><path class="flmw145rc"/><path class="fjq0pl70c"/><path class="egwplhi-f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:safari-duo" {...props}></Icon>

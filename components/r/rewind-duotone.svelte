<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pz16xacpd.css';
import '../../css/y/y9arhtm8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pz16xacpd"/><path class="y9arhtm8a"/><path class="pz16xacpd"/><path class="y9arhtm8a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rewind-duotone" {...props}></Icon>

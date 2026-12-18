<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/ddv9cx5id.css';
import '../../css/l/lkhe0zbla.css';
import '../../css/v/v5yh7zb2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ddv9cx5id"/><path clip-rule="evenodd" class="lkhe0zbla"/><path class="v5yh7zb2h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ball-football-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/p/pq9e7xbdf.css';
import '../../css/p/plr40ubsn.css';
import '../../css/l/l005-rw7v.css';
import '../../css/d/d-e424q9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pq9e7xbdf"/><circle class="plr40ubsn"/><circle class="l005-rw7v"/><circle class="d-e424q9g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:person-cycling" {...props}></Icon>

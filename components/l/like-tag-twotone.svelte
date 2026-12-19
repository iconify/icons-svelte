<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/p/pzmgp_bql.css';
import '../../css/h/h81grfqvz.css';
import '../../css/n/njhe0qbhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><g class="n52mgrb1s"><path class="pzmgp_bql"/><path class="h81grfqvz"/></g><path class="njhe0qbhb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-tag-twotone" {...props}></Icon>

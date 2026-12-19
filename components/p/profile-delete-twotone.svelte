<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/z/z2tlg316u.css';
import '../../css/d/dh6qfquhw.css';
import '../../css/d/di2gobcxa.css';
import '../../css/w/whainbbuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="n52mgrb1s"><path class="z2tlg316u"/><path class="dh6qfquhw"/></g><path class="di2gobcxa"/><path class="whainbbuj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-delete-twotone" {...props}></Icon>
